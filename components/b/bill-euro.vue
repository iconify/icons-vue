<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pzl5uvhgp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pzl5uvhgp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bill-euro" /></template>
