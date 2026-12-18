<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j2fwloyuv.css';
import '../../css/a/a6iglpzow.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j2fwloyuv"/><path class="a6iglpzow"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:download-bar-down-duo-solid" /></template>
