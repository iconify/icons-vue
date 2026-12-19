<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qux-yqidw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qux-yqidw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:clickhouse" /></template>
