<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wnfzkwhyt.css';
import '../../css/j/jb-1dsv2h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wnfzkwhyt"/><path class="jb-1dsv2h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:trophy-duo-solid" /></template>
