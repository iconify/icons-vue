<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yk4vx_kke.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yk4vx_kke"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:upper-case" /></template>
