<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t1v6gns_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t1v6gns_r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:car-front-view" /></template>
