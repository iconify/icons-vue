<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z6b70_i9u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z6b70_i9u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-check" /></template>
