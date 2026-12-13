<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t2_pq3goz.css';
import '../../css/v/v27v-8bsy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="t2_pq3goz"/><path class="v27v-8bsy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:run-ai" /></template>
