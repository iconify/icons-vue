<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/flm0oduji.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="flm0oduji"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-z" /></template>
