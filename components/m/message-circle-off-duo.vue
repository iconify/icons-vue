<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/sxoooq6dl.css';
import '../../css/q/qr4ochb5c.css';
import '../../css/b/bg1gi7bsy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="sxoooq6dl"/><path class="qr4ochb5c wm-s"/><path class="bg1gi7bsy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:message-circle-off-duo" /></template>
