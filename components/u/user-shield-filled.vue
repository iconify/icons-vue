<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/le70d63gl.css';
import '../../css/u/uie3bfjct.css';
import '../../css/x/xu5ev5e_g.css';
import '../../css/g/gpifw7shz.css';
import '../../css/n/nyeqy1xus.css';
import '../../css/v/vftmbtb4a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="le70d63gl"/><path class="uie3bfjct"/><path class="xu5ev5e_g"/><path class="gpifw7shz"/><path class="nyeqy1xus"/><path class="vftmbtb4a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:user-shield-filled" /></template>
