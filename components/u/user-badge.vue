<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/d/dccobwjld.css';
import '../../css/d/dnfrg0vkt.css';
import '../../css/o/o4z42acic.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="dccobwjld"/><path class="dnfrg0vkt"/><path class="o4z42acic"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:user-badge" /></template>
