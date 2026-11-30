<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vxqozhbnq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vxqozhbnq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:react-bootstrap-logo" /></template>
