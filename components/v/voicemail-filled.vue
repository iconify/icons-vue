<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/v0g2bb87v.css';
import '../../css/b/b20hsqbmn.css';
import '../../css/o/oajxu3bxp.css';
import '../../css/j/jqqaabbnp.css';
import '../../css/n/ngi12obiy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="v0g2bb87v"/><path class="b20hsqbmn"/><path class="oajxu3bxp"/><path class="jqqaabbnp"/><path class="ngi12obiy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:voicemail-filled" /></template>
