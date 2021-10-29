<h1 align="center">Moderation Module</h1>

<h2>Introduction</h2>

<p>The moderation module provides utilities for moderators of discord servers.</p>

<h2>Commands</h2>

<p>

<ul>
    <li>
        /moderation
        <ul>
            <li>
                <i>lock [channel] [reason] [duration?]</i> - denies the @everyone role speaking permissions in the specified channel
            </li>
            <li>
                <i>unlock [channel]]</i> - allows the @everyone role speaking permissions in the specified channel
            </li>
            <li>
                <i>discipline kick [user] [reason]</i> - kicks a user from the server
            </li>
            <li>
                <i>discipline mute [user] [reason] [duration]</i> - mutes a user by giving them the configured muted role
            </li>
            <li>
                <i>discipline ban [user] [reason] [delete message history]</i> - bans a user, optionally deleting their messages from the past 7 days
            </li>
            <li>
                <i>thread-auto-join add-role</i> - adds a role to the list of roles that are automatically added to threads when they are created, this can be useful to ensure there are always moderators in threads.
            </li>
            <li>
                <i>thread-auto-join remove-role</i> - removes a role from the list of roles that are automatically added to threads when they are created.
            </li>
        </ul>
    </li>
</ul>
