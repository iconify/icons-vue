<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/miusgdbpn.css';
import '../../css/k/knbuq-bcp.css';
import '../../css/e/e4zqaibmk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="miusgdbpn"/><path class="knbuq-bcp"/><path class="e4zqaibmk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:to-1x1" /></template>
