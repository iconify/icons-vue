<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/y/y1m-4jb1g.css';
import '../../css/j/j1ljob4as.css';
import '../../css/p/p-vfdnbwn.css';
import '../../css/u/uuecqeb2l.css';
import '../../css/b/b4rbrybwm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="y1m-4jb1g"/><path class="j1ljob4as wm-k"/><path class="p-vfdnbwn wm-a"/><path class="uuecqeb2l wm-k"/><path class="b4rbrybwm wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:message-circle-reply-sketch" /></template>
