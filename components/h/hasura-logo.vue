<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l8r1fun7v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l8r1fun7v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hasura-logo" /></template>
