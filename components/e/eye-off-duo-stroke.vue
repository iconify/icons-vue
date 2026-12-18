<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nz-u_nbic.css';
import '../../css/j/jy5zycc2y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nz-u_nbic"/><path class="jy5zycc2y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:eye-off-duo-stroke" /></template>
