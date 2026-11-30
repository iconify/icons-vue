<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jcbc7rpks.css';
import '../../css/y/y4uignhtr.css';
import '../../css/g/g2f7r-bni.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jcbc7rpks"/><path class="jcbc7rpks"/><path class="y4uignhtr"/><path class="g2f7r-bni"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:message-reply-duotone" /></template>
