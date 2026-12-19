<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tpw4dobbn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tpw4dobbn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:anchor-2" /></template>
