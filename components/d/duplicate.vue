<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qvkj6mb3t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qvkj6mb3t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:duplicate" /></template>
