<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gvynx-bch.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gvynx-bch"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-split-up" /></template>
