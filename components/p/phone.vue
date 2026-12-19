<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ef895lxdh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ef895lxdh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:phone" /></template>
