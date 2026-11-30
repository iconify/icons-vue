<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dqa9-ibqk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dqa9-ibqk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:play-outline" /></template>
