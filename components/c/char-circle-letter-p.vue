<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eq7g-fbtg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eq7g-fbtg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-letter-p" /></template>
