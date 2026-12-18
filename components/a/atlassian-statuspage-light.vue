<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zupmdrcrt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="zupmdrcrt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:atlassian-statuspage-light" /></template>
