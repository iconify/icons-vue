<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lzo2sabvm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lzo2sabvm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:anvil" /></template>
