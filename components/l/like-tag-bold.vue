<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dble-ccmy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dble-ccmy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:like-tag-bold" /></template>
