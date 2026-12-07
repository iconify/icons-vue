<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dqopt0bzb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="dqopt0bzb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:sign-with-justified-text-on-post-with-base-plate" /></template>
