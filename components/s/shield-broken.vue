<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/libo0ib0a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="libo0ib0a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:shield-broken" /></template>
