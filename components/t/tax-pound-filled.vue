<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/as9lk5buz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="as9lk5buz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:tax-pound-filled" /></template>
