<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x8d4_kbqb.css';
import '../../css/t/t0dwagwpv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x8d4_kbqb"/><path class="t0dwagwpv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:credit-card-contrast" /></template>
