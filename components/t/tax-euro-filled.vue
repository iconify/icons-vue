<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tqgjhcbys.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tqgjhcbys"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:tax-euro-filled" /></template>
