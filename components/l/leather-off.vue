<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kj-o5fbmu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kj-o5fbmu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:leather-off" /></template>
