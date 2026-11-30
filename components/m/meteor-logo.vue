<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kw1-d7bpg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kw1-d7bpg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:meteor-logo" /></template>
