<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k06_hgmqk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k06_hgmqk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-not-equal" /></template>
