<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oqmf5fbbw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="oqmf5fbbw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:netmedic-light" /></template>
