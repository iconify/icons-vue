<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/deizracqj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="deizracqj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:couchbase-logo-filled" /></template>
