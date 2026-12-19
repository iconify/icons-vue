<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gzd1yydum.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gzd1yydum"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-pi" /></template>
