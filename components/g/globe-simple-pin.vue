<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kn-jqb_kq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="kn-jqb_kq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-simple-pin" /></template>
