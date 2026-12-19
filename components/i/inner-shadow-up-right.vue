<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q-u6ci-sn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q-u6ci-sn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:inner-shadow-up-right" /></template>
