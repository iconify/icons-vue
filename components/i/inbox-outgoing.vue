<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/u/u64j3ogbb.css';
import '../../css/l/l24rpx0vi.css';
import '../../css/j/jywbhhbfc.css';
import '../../css/f/fd3c50b6m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="u64j3ogbb"/><path class="l24rpx0vi"/><path class="jywbhhbfc"/><path class="fd3c50b6m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:inbox-outgoing" /></template>
