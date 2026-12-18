<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ywttkpgfq.css';
import '../../css/z/z_o5voskt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ywttkpgfq"/><path clip-rule="evenodd" class="z_o5voskt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:credit-card-solid" /></template>
