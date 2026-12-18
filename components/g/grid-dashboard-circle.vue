<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ouk9kkb5i.css';
import '../../css/k/k03x0kbwm.css';
import '../../css/t/t6pkxpb-u.css';
import '../../css/m/mxwv6ccgy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ouk9kkb5i"/><path class="k03x0kbwm"/><path class="t6pkxpb-u"/><path class="mxwv6ccgy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:grid-dashboard-circle" /></template>
