<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c6fybublw.css';
import '../../css/s/svciewc0i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="c6fybublw"/><path class="svciewc0i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:vast-light" /></template>
