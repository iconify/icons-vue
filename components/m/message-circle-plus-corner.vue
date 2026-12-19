<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kcq-afxnp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kcq-afxnp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-plus-corner" /></template>
