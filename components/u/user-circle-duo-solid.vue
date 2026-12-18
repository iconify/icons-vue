<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/di1qgf_8z.css';
import '../../css/x/xnbaxhbbk.css';
import '../../css/x/xgndcwb3k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="di1qgf_8z"/><path class="xnbaxhbbk"/><path class="xgndcwb3k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:user-circle-duo-solid" /></template>
