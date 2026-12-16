<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fmvyxvblz.css';
import '../../css/d/de1sl_bwm.css';
import '../../css/n/n_6l91pyd.css';
import '../../css/x/xa3wt6bpx.css';
import '../../css/d/dmozppbkw.css';
import '../../css/v/vwtx3hmws.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fmvyxvblz wm-k"/><path class="de1sl_bwm wm-k"/><path class="n_6l91pyd wm-k"/><path class="wm-k xa3wt6bpx"/><path class="dmozppbkw wm-a"/><path class="vwtx3hmws wm-a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:red-lantern" /></template>
