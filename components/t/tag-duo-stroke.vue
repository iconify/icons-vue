<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ne93fxbed.css';
import '../../css/n/nzs71tmxr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ne93fxbed"/><path class="nzs71tmxr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:tag-duo-stroke" /></template>
