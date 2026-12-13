<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zir3ujbxv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="zir3ujbxv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jfrog-ai-security" /></template>
