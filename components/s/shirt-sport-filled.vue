<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yq325-bjj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yq325-bjj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:shirt-sport-filled" /></template>
