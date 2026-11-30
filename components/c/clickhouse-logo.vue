<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d1j6q30qk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d1j6q30qk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clickhouse-logo" /></template>
