<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ocjslmbta.css';
import '../../css/p/p_of1ybbz.css';
import '../../css/s/sxovvvvvb.css';
import '../../css/w/wp2sqvv-b.css';
import '../../css/i/il9y06b0o.css';
import '../../css/l/l5wqjv37b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ocjslmbta"/><path class="p_of1ybbz"/><path class="sxovvvvvb"/><path class="wp2sqvv-b"/><path class="il9y06b0o"/><path class="l5wqjv37b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:cf-1x1" /></template>
