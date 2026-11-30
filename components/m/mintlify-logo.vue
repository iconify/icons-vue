<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jkh_vobqp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jkh_vobqp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mintlify-logo" /></template>
