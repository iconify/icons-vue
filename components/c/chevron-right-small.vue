<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kzkeiebur.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kzkeiebur"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:chevron-right-small" /></template>
