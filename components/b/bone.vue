<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v0hy9gfvs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v0hy9gfvs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:bone" /></template>
