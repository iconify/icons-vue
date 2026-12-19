<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sgo_sybdh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sgo_sybdh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:currency-yen" /></template>
