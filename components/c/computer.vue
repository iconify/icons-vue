<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fu6c2_kxr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fu6c2_kxr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:computer" /></template>
