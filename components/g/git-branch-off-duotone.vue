<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q6o2_lyxj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary q6o2_lyxj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:git-branch-off-duotone" /></template>
