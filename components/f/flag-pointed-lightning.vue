<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zbqxlv9ld.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zbqxlv9ld"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flag-pointed-lightning" /></template>
