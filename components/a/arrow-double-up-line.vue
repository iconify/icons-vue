<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hy5uc2niv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hy5uc2niv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-double-up-line" /></template>
