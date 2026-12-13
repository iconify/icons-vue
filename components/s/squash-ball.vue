<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hj6-5m_wo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="hj6-5m_wo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:squash-ball" /></template>
