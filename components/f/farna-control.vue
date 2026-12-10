<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hvnw8qb1x.css';
import '../../css/p/p9h_apccy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<rect class="hvnw8qb1x"/><path class="p9h_apccy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:farna-control" /></template>
