<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sew47rk5d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sew47rk5d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-branch-plus" /></template>
