<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n92wrnt-x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n92wrnt-x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-number-angular-8" /></template>
