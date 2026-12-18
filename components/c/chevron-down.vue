<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bl6-9tn-w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bl6-9tn-w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-down" /></template>
