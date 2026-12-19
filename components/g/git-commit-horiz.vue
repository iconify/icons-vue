<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fzyl6mbkz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fzyl6mbkz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-commit-horiz" /></template>
