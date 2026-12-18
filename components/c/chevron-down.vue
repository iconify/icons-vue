<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/usve9v1rb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="usve9v1rb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:chevron-down" /></template>
