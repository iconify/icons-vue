<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x8ilz6bdy.css';
import '../../css/d/d6-wtrbnx.css';
import '../../css/z/z0hx5g0ms.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x8ilz6bdy"/><path class="d6-wtrbnx"/><path class="z0hx5g0ms"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:git-branch-duo-stroke" /></template>
