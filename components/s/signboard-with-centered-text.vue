<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jjnlgw9uy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="jjnlgw9uy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:signboard-with-centered-text" /></template>
