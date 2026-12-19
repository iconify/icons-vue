<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kcsstsbqv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kcsstsbqv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-number-8" /></template>
