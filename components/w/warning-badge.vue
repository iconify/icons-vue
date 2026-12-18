<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h01tyzbfu.css';
import '../../css/b/b640qrbyg.css';
import '../../css/v/vpop23dbh.css';
import '../../css/o/okpml7bqz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="b640qrbyg"/><path class="vpop23dbh"/><path class="okpml7bqz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:warning-badge" /></template>
