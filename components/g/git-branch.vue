<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z_96wjbzr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z_96wjbzr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-branch" /></template>
