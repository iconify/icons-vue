<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oxlv42b-k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oxlv42b-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-branch-2" /></template>
