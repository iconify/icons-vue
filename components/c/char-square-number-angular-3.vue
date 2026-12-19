<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oubdkebpz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oubdkebpz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-number-angular-3" /></template>
