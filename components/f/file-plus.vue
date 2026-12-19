<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zkw7o58ht.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zkw7o58ht"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-plus" /></template>
