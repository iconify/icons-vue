<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ly_s85bgf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ly_s85bgf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bill-line" /></template>
