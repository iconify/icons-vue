<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g525dbc4d.css';
import '../../css/e/edxnb2met.css';
import '../../css/u/ua10nn2pp.css';
import '../../css/e/e32xfxbzm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g525dbc4d"/><path class="edxnb2met"/><path class="ua10nn2pp"/><path class="e32xfxbzm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:grid-dashboard-circle-solid" /></template>
