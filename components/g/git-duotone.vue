<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xquqwlb6u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary xquqwlb6u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:git-duotone" /></template>
