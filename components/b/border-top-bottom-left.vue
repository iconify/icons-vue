<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xa4qafbpv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xa4qafbpv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-top-bottom-left" /></template>
