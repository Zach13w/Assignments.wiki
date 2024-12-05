# Access Modifiers (Public, Private, Protected)
Access modifiers are keywords that control what parts of the code can interact with the members of a class. The public modifier allows all code to interact with the member. The private modifier prevents all code outside the class from interacting with the member. The protected modifier, similar to the private modifier, prevents code outside the class from interacting with the member but grants inherited classes access.

```c++
class parent
{

    private: 
        int ssn;

    public:
        string name;

    protected:
        int inheritance;
}
```

![image](https://github.com/user-attachments/assets/3cf40355-b895-49cf-a440-c4a75e5fbead)
