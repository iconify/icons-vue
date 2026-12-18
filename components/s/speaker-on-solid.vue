<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/opkiv2bbw.css';
import '../../css/r/r_t2okfoh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="opkiv2bbw"/><path clip-rule="evenodd" class="r_t2okfoh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:speaker-on-solid" /></template>
