<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b0_r-elfk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="b0_r-elfk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:anguished-face-with-spots-in-circle-outline" /></template>
