<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/veovbpbll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="veovbpbll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fig-logo" /></template>
