<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/si89s52dn.css';
import '../../css/c/cu6so-m6c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="si89s52dn"/><circle class="cu6so-m6c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:pw-1x1" /></template>
