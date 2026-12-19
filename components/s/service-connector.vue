<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pq1ukqbhu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pq1ukqbhu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:service-connector" /></template>
