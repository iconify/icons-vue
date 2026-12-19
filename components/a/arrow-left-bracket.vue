<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/az3f00-zb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="az3f00-zb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-left-bracket" /></template>
