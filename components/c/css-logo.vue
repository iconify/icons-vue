<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yg7cvj0dn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yg7cvj0dn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:css-logo" /></template>
