<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/z/z51z6b_cv.css';
import '../../css/i/iym-rnbyp.css';
import '../../css/b/b_3sk2btv.css';
import '../../css/p/p5bqdj6te.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="z51z6b_cv"/><path class="iym-rnbyp"/><path class="b_3sk2btv"/><path class="p5bqdj6te"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:message-square-reply-duotone" /></template>
