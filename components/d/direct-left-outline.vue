<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b95kifx6r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b95kifx6r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-left-outline" /></template>
