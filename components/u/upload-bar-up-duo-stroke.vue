<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cgtvh035g.css';
import '../../css/i/iw1u8sbzs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cgtvh035g"/><path class="iw1u8sbzs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:upload-bar-up-duo-stroke" /></template>
