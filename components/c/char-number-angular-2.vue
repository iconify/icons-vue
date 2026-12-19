<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hfu686brf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hfu686brf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-number-angular-2" /></template>
