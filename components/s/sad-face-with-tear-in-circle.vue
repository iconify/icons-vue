<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ozx1eubee.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ozx1eubee"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:sad-face-with-tear-in-circle" /></template>
