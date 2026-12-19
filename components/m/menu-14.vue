<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c_6ulju2d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c_6ulju2d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:menu-14" /></template>
