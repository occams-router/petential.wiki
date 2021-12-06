https://tailwindcss.com/docs
A utility-first CSS framework for rapidly building custom user interfaces. Install the dependency and import tailwind into your component

//EX
<View style={[tailwind('bg-pink-600 rounded-lg rounded-tr-none px-5 py-3 mx-3 my-2'), 
        {alignSelf: "flex-start"},]}>
            <Text style={tailwind('text-white')}>
                {message.message}
            </Text>
        </View>
        <View style={[tailwind('px-5 py-3'), {alignSelf: "flex-start"}]}>
        <Text>
        {moment(message.timestamp?.toDate()).fromNow()}
</Text>
     </View>
        </View>

Tailwind (arguably) allows for easier inline styling, and can also be paired with traditional CSS when included in an array. (style={[tailwind('px-5 py-3'), {alignSelf: "flex-start"}]})

tailwind('bg-pink-600 rounded-lg ')
This sets up our selected view to a background of pink-600 which is a darker pink, rounded-lg controls our border radius and makes it rounded, no commas are required between tailwind styles
 