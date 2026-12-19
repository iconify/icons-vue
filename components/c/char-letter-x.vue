<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/npt8x5qxw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="npt8x5qxw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-letter-x" /></template>
