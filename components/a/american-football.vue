<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a4fo1mbhz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a4fo1mbhz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:american-football" /></template>
