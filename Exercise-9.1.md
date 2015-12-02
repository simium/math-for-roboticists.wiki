## Exercise 9.1 explained

The approach to solving this exercise has been to literally "translate" the formulas in problem 14 into vector/matrices code in C++ by using the powerful Eigen library.

First of all, we declare the coordinates **p wrt O**, **m wrt B** and **q wrt S** as well as the angles theta & beta. For the coordinates the **Vector2f** class is very useful and we use type double for the angles.

    Vector2f p_O(10.8, -2.7);
    Vector2f m_B(3.1, 1.2);
    double theta = 28.0;
    double beta = 41.0;
    Vector2f q_S(12.0, 3.0);

Then, we declare the rotation matrices **R of B wrt O** and **R of S wrt B** using the given formula. The class **Matrix2f** is what we need to declare these matrices and the class _math.h_ provides **sin()** and **cos()**.

    Matrix2f R_B_O;
    Matrix2f R_S_B;

    R_B_O << cos(theta), -sin(theta), sin(theta), cos(theta);
    R_S_B << cos(beta), -sin(beta), sin(beta), cos(beta);

Once we have the coordinates and the rotation matrices, we can represent the transformation matrices by stacking vertically the **Matrix2f** rotation matrices and the **Vector2f** points and adding a third row for the extra dimension, thus creating a **Matrix3f** transformation matrix.

    Matrix3f T_B_O;
    Matrix3f T_S_B;

    T_B_O << R_B_O, p_O, 0, 0, 1;
    T_S_B << R_S_B, m_B, 0, 0, 1;

By using the transformation matrices, we can easily compute the coordinates of **q wrt B** and **q wrt O**.

    Vector3f q_S_tmp(q_S[0], q_S[1], 1);

    Vector3f q_B_tmp = T_S_B * q_S_tmp;
    Vector3f q_O_tmp = T_B_O * T_S_B * q_S_tmp;

    Vector2f q_B(q_B_tmp[0], q_B_tmp[1]);
    Vector2f q_O(q_O_tmp[0], q_O_tmp[1]);
