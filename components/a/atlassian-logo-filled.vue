<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hg7jl8bhx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hg7jl8bhx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:atlassian-logo-filled" /></template>
