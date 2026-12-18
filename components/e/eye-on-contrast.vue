<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o8jb8fbye.css';
import '../../css/i/iiqe6rb0r.css';
import '../../css/l/losky_bho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o8jb8fbye"/><path class="iiqe6rb0r"/><path class="losky_bho"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:eye-on-contrast" /></template>
