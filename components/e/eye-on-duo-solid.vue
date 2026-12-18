<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bobfxtmja.css';
import '../../css/o/ohrkblbnh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bobfxtmja"/><path clip-rule="evenodd" class="ohrkblbnh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:eye-on-duo-solid" /></template>
