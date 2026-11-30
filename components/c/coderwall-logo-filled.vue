<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pq2gvqz0p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pq2gvqz0p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:coderwall-logo-filled" /></template>
