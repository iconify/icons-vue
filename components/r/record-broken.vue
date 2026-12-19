<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a33-kh-7z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a33-kh-7z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:record-broken" /></template>
