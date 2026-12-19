<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p245slbgi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p245slbgi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:squares-union-arrow-up-right" /></template>
